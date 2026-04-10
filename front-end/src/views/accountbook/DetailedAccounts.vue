<template>
	<app-content class="h-panel">
		<div class="h-panel-bar">
			<span class="h-panel-title"><template v-if="subject">{{subject.name}}</template><template v-if="subject && subject.unit">(单位:{{subject.unit}})</template> - 明细账 </span>
		</div>
		<div class="margin-right-left margin-top margin-bottom">
			<account-date-choose v-model="accountDate"/>
			<Checkbox :disabled="numPriceDisabled" v-model="showNumPrice" style="margin-left: 10px;">显示数量金额</Checkbox>
			<span class="float-right">
				<Button :disabled="!datalist.length" color="primary" size="s" @click="printContent" style="margin-left: 15px;">打印</Button>
				<Button :disabled="!datalist.length" color="primary" size="s" @click="exportExcel" style="margin-left: 10px;">导出Excel</Button>
			</span>
		</div>
		<Row class="h-panel-body" type="flex" :space-x="10">
			<Cell :flex="1" style="overflow-x: auto;">
				<table class="cus-table" v-if="!showNumPrice">
					<thead class="header">
					<tr>
						<td>日期</td>
						<td>凭证字号</td>
						<td>科目</td>
						<td>摘要</td>
						<td>借方</td>
						<td>贷方</td>
						<td>方向</td>
						<td>余额</td>
					</tr>
					</thead>
					<tbody>
					<tr v-for="item in datalist" :key="item.subjecId">
						<td>{{item.voucherDate}}</td>
						<td>
							<router-link v-if="item.voucherId" :to="{name:'VoucherForm',params:{voucherId:item.voucherId}}">{{item.word}}-{{item.code}}</router-link>
						</td>
						<td>{{item.subjectName}}</td>
						<td>{{item.summary}}</td>
						<td class="text-right">{{item.debitAmount|numFormat}}</td>
						<td class="text-right">{{item.creditAmount|numFormat}}</td>
						<td class="text-center">{{item.balanceDirection}}</td>
						<td class="text-right">{{item.balance|numFormat}}</td>
					</tr>
					<tr v-if="!datalist.length">
						<td colspan="8" class="text-center padding">暂无数据</td>
					</tr>
					</tbody>
				</table>
				<table class="cus-table" style="width: 1550px;" v-else>
					<thead class="header">
					<tr>
						<td rowspan="2" width="100">日期</td>
						<td rowspan="2" width="100">凭证字号</td>
						<td rowspan="2" width="150">科目</td>
						<td rowspan="2" width="200">摘要</td>
						<td colspan="3">借方发生额</td>
						<td colspan="3">贷方发生额</td>
						<td colspan="4">余额</td>
					</tr>
					<tr>
						<td width="100">数量</td>
						<td width="100">单价</td>
						<td width="100">金额</td>
						<td width="100">数量</td>
						<td width="100">单价</td>
						<td width="100">金额</td>
						<td width="100">方向</td>
						<td width="100">数量</td>
						<td width="100">单价</td>
						<td width="100">金额</td>
					</tr>
					</thead>
					<tbody>
					<tr v-for="item in datalist" :key="item.subjecId">
						<td>{{item.voucherDate}}</td>
						<td>
							<router-link v-if="item.voucherId" :to="{name:'VoucherForm',params:{voucherId:item.voucherId}}">{{item.word}}-{{item.code}}</router-link>
						</td>
						<td class="nowrap">{{item.subjectName}}</td>
						<td class="nowrap">{{item.summary}}</td>
						<td class="text-right">{{item.debitAmount&&item.balanceDirection=='借'?item.num:''}}</td>
						<td class="text-right">{{item.debitAmount&&item.balanceDirection=='借'?item.price:''}}</td>
						<td class="text-right">{{item.debitAmount|numFormat}}</td>
						<td class="text-right">{{item.creditAmount&&item.balanceDirection=='贷'?item.num:''}}</td>
						<td class="text-right">{{item.creditAmount&&item.balanceDirection=='贷'?item.price:''}}</td>
						<td class="text-right">{{item.creditAmount|numFormat}}</td>
						<td class="text-center">{{item.balanceDirection}}</td>
						<td class="text-right">{{item.numBalance|numFormat}}</td>
						<td class="text-right">{{item.price|numFormat}}</td>
						<td class="text-right">{{item.balance|numFormat}}</td>
					</tr>
					<tr v-if="!datalist.length">
						<td colspan="8" class="text-center padding">暂无数据</td>
					</tr>
					</tbody>
				</table>
			</Cell>
			<Cell v-width="200">
				<Tree v-model="subjectId" @select="subjectSelect" :option="param" ref="subject" filterable selectOnClick className="h-tree-theme-row-selected"></Tree>
			</Cell>
		</Row>
	</app-content>
</template>

<script>
	import { mapState } from 'vuex';
	import XLSX from 'xlsx'
	export default {
		name: 'DetailedAccounts',
		data() {
			return {
				unitName: '',
				loading: false,
				param: {
					keyName: 'id',
					parentName: 'parentId',
					titleName: 'subjectFullName',
					dataMode: 'list',
					datas: []
				},
				datalist: [],
				subjectId: null,
				showNumPrice: false,
				numPriceDisabled: true,
				accountDate: null,
				subject: null
			};
		},
		watch: {
			subject() {
				let org = this.showNumPrice;
				if (this.subject.unit) {
					this.numPriceDisabled = false;
					this.showNumPrice = true;
				} else {
					this.showNumPrice = false;
				}
				if (org == this.showNumPrice) {
					this.loadList();
				}
			},
			showNumPrice() {
				this.loadList();
			},
			accountDate() {
				this.loadSubject();
			}
		},
		computed: {
			...mapState(['currentAccountSets']),
		},
		mounted() {
			// 初始化会计期间，如果store中没有则使用当前月份
			if (this.currentAccountSets && this.currentAccountSets.currentAccountDate) {
				this.accountDate = this.currentAccountSets.currentAccountDate;
			} else {
				// 使用当前年月
				let now = new Date();
				this.accountDate = now.getFullYear() + '-' + (now.getMonth() + 1);
			}
			// 直接调用loadSubject加载数据
			this.$nextTick(() => {
				this.loadSubject();
			});
		},
		methods: {
			// 获取会计期间的最后一天
			getAccountPeriodEnd(accountDate) {
				if (!accountDate) return '';
				let parts = accountDate.split('-');
				let year = parseInt(parts[0]);
				let month = parseInt(parts[1]);
				let lastDay = new Date(year, month, 0).getDate();
				return year + '-' + month + '-' + lastDay;
			},
			loadSubject() {
				this.datalist = [];
				this.$api.accountbook.loadSubject({accountDate: this.accountDate}).then(({data}) => {
					this.$set(this.param, "datas", data);
					if (data.length) {
						this.subjectId = data[0].id;
						this.subject = data[0];
					}
				});
			},
			loadList() {
				this.loading = true;
				this.$api.accountbook.loadVoucherDetails({
					accountDate: this.accountDate,
					subjectId: this.subjectId,
					showNumPrice: this.showNumPrice,
					subjectCode: this.subject.code
				}).then(({data}) => {
					this.datalist = data;
					this.loading = false;
				});
			},
			subjectSelect(node) {
				this.subject = node;
			},
			printContent() {
				let tableEl = document.querySelector('.cus-table');
				if (!tableEl) {
					this.$Message.warn('没有数据可打印');
					return;
				}
				
				let unitName = this.currentAccountSets ? (this.currentAccountSets.unitName || this.currentAccountSets.name || '') : '';
			let periodEnd = this.getAccountPeriodEnd(this.accountDate);
				let html = '<html><head><meta charset="utf-8"><title>明细账</title><style>';
				html += 'body{font-family:"宋体";font-size:12px;}table{width:100%;border-collapse:collapse;}td,th{border:1px solid #333;padding:4px;font-size:11px;}';
				html += '</style></head><body>';
				html += '<h2 style=\"text-align:center\">' + (unitName ? unitName + ' ' : '') + (this.subject ? this.subject.name : '') + ' 明细账</h2>';
				html += '<p style=\"text-align:left\">单位名称：' + unitName + ' &nbsp;&nbsp;&nbsp; 会计期间：' + (periodEnd || '') + '</p>';
				html += tableEl.outerHTML;
				html += '</body></html>';
				
				let printWindow = window.open('', '_blank');
				printWindow.document.write(html);
				printWindow.document.close();
				setTimeout(() => printWindow.print(), 500);
			},
			exportExcel() {
				try {
					let tables = document.querySelectorAll('.h-panel-body table');
					let table = null;
					for (let i = 0; i < tables.length; i++) {
						if (tables[i].rows && tables[i].rows.length > 0) {
							table = tables[i];
							break;
						}
					}
					
					if (!table) {
						this.$Message.warn('没有找到表格');
						return;
					}
					
					let rows = [];
					let trs = table.querySelectorAll('tr');
					for (let i = 0; i < trs.length; i++) {
						let row = [];
						let cells = trs[i].querySelectorAll('td,th');
						for (let j = 0; j < cells.length; j++) {
							row.push(cells[j].innerText.trim());
						}
						if (row.length > 0) rows.push(row);
					}
					
					if (rows.length <= 1) {
						this.$Message.warn('没有数据可导出');
						return;
					}
					
					var XLSX = require('xlsx');
					let wb = XLSX.utils.book_new();
					let ws = XLSX.utils.aoa_to_sheet(rows);
					XLSX.utils.book_append_sheet(wb, ws, '明细账');
					XLSX.writeFile(wb, '明细账.xlsx');
				} catch(e) {
					console.error('Export error:', e);
					this.$Message.error('导出失败: ' + e.message);
				}
			}
		}
	};
</script>
