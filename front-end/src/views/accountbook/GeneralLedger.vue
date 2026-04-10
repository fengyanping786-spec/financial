<template>
	<app-content class="h-panel">
		<div class="h-panel-bar">
			<span class="h-panel-title">总账</span>
		</div>
		<div class="margin-right-left margin-top">
			<account-date-choose v-model="accountDate"/>
			<span class="float-right">
				<Checkbox v-model="showNumPrice">显示数量金额</Checkbox>
				<Button color="primary" size="s" @click="printContent" style="margin-left: 15px;">打印</Button>
				<Button color="primary" size="s" @click="exportExcel" style="margin-left: 10px;">导出Excel</Button>
			</span>
		</div>
		<div class="h-panel-body margin" :space-x="10" style="overflow-x: auto;padding: 0;">
			<Loading text="总账数据加载中..." :loading="loading"></Loading>
			<table class="summary" v-if="!showNumPrice">
				<tr class="header bg-primary-color white-color">
					<td>科目编码</td>
					<td>科目名称</td>
					<td>期间</td>
					<td>摘要</td>
					<td>借方金额</td>
					<td>贷方金额</td>
					<td>方向</td>
					<td>余额</td>
				</tr>
				<template v-for="item in datalist">
					<tr class="bg-gray3-color">
						<td colspan="8">
							<span @click="toggleSummary(item)" class="text-hover">
								<i class="fa fa-caret-down" :class="{'fa-caret-right':item._expand}"></i>
								<span class="primary-color font-bold"> {{item.subject.name}}</span>
							</span>
						</td>
					</tr>
					<tr v-if="!item._expand" class="summary" v-for="s in item.summary">
						<td>{{item.subject.code}}</td>
						<td>{{item.subject.name}}</td>
						<td>{{s.voucherDate|fqFormat}}</td>
						<td>{{s.summary}}</td>
						<td align="right">{{s.debitAmount}}</td>
						<td align="right">{{s.creditAmount}}</td>
						<td align="center">{{s.balanceDirection}}</td>
						<td align="right">{{s.balance}}</td>
					</tr>
				</template>
				<tr v-if="!datalist.length">
					<td colspan="8" class="text-center padding">暂无数据</td>
				</tr>
			</table>
			<table v-else class="cus-table" style="width: 1780px;">
				<thead class="header">
				<tr>
					<td rowspan="2" width="100">科目编码</td>
					<td rowspan="2" width="100">科目名称</td>
					<td rowspan="2" width="80">单位</td>
					<td colspan="4">期初余额</td>
					<td colspan="2">本期借方</td>
					<td colspan="2">本期贷方</td>
					<td colspan="2">本年累计借方</td>
					<td colspan="2">本年累计贷方</td>
					<td colspan="4">期末余额</td>
				</tr>
				<tr>
					<td width="100">方向</td>
					<td width="100">数量</td>
					<td width="100">单价</td>
					<td width="100">金额</td>
					<td width="100">数量</td>
					<td width="100">金额</td>
					<td width="100">数量</td>
					<td width="100">金额</td>
					<td width="100">数量</td>
					<td width="100">金额</td>
					<td width="100">数量</td>
					<td width="100">金额</td>
					<td width="100">方向</td>
					<td width="100">数量</td>
					<td width="100">单价</td>
					<td width="100">金额</td>
				</tr>
				</thead>
				<tr v-for="{subject,summary} in datalist" :key="subject.id">
					<td>{{subject.code}}</td>
					<td>{{subject.name}}</td>
					<td class="text-center">{{subject.unit}}</td>
					<td class="text-center">{{summary[0].balanceDirection}}</td>
					<td class="text-right">{{summary[0].num}}</td>
					<td class="text-right">{{summary[0].price|numFormat}}</td>
					<td class="text-right">{{summary[0].balance|numFormat}}</td>
					<td class="text-right">{{summary[1].debitAmount ? summary[1].num:''}}</td>
					<td class="text-right">{{summary[1].debitAmount|numFormat}}</td>
					<td class="text-right">{{summary[1].creditAmount ? summary[1].num:''}}</td>
					<td class="text-right">{{summary[1].creditAmount|numFormat}}</td>
					<td class="text-right">{{summary[2].debitAmount ? summary[2].num:''}}</td>
					<td class="text-right">{{summary[2].debitAmount|numFormat}}</td>
					<td class="text-right">{{summary[2].creditAmount ? summary[2].num:''}}</td>
					<td class="text-right">{{summary[2].creditAmount|numFormat}}</td>
					<td class="text-center">{{summary[1].balanceDirection}}</td>
					<td class="text-right">{{summary[1].num}}</td>
					<td class="text-right">{{summary[1].price|numFormat}}</td>
					<td class="text-right">{{summary[1].balance|numFormat}}</td>
				</tr>
			</table>
		</div>
	</app-content>
</template>

<script>
	import XLSX from 'xlsx'
	export default {
		name: 'GeneralLedger',
		data() {
			return {
				unitName: '',
				loading: false,
				accountDate: null,
				showNumPrice: false,
				numPriceDisabled: true,
				datalist: []
			};
		},
		watch: {
			accountDate() {
				this.loadList();
			},
			showNumPrice() {
				this.loadList();
			}
		},
		computed: {
			...mapState(['currentAccountSets']),
		},
		mounted() {
			// 初始化会计期间
			if (this.currentAccountSets && this.currentAccountSets.currentAccountDate) {
				this.accountDate = this.currentAccountSets.currentAccountDate;
			} else {
				let now = new Date();
				this.accountDate = now.getFullYear() + '-' + (now.getMonth() + 1);
			}
			this.$nextTick(() => {
				this.loadList();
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
			loadList() {
				this.loading = true;
				this.$api.accountbook.loadGeneralLedger({
					accountDate: this.accountDate,
					showNumPrice: this.showNumPrice
				}).then(({data}) => {
					this.datalist = data;
					this.loading = false;
				});
			},
			toggleSummary(item) {
				this.$set(item, '_expand', !item._expand)
			},
			printContent() {
				// 直接使用页面可见区域HTML打印
				let tableEl = document.querySelector('.summary');
				if (!tableEl) {
					this.$Message.warn('没有数据可打印');
					return;
				}
				
				// 添加标题和时间
				let html = '<html><head><meta charset="utf-8"><title>总账</title><style>';
				html += 'body{font-family:"宋体";font-size:12px;}table{width:100%;border-collapse:collapse;}td,th{border:1px solid #333;padding:4px;font-size:11px;}';
				html += '</style></head><body>';
				html += '<h2 style="text-align:center">总账</h2>';
				let unitName = this.currentAccountSets ? (this.currentAccountSets.unitName || this.currentAccountSets.name || '') : '';
			let periodEnd = this.getAccountPeriodEnd(this.accountDate);
			html += '<p style=\"text-align:center\">会计期间：' + (periodEnd || '') + '</p>';
				
				// 复制表格内容
				html += tableEl.outerHTML;
				html += '</body></html>';
				
				let printWindow = window.open('', '_blank');
				printWindow.document.write(html);
				printWindow.document.close();
				setTimeout(() => printWindow.print(), 500);
			},
			exportExcel() {
				try {
					// Find any table in the panel body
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
					XLSX.utils.book_append_sheet(wb, ws, '总账');
					XLSX.writeFile(wb, '总账.xlsx');
				} catch(e) {
					console.error('Export error:', e);
					this.$Message.error('导出失败: ' + e.message);
				}
			}
		}
	};

import { mapState } from 'vuex';</script>

<style scoped lang="less">
	.summary {
		width: 100%;
		border-collapse: collapse;

		td {
			padding: 0 8px;
			border: 1px solid #eee;
			font-size: 12px;
			height: 32px;
		}

		.summary:nth-child(even) {
			background-color: #f8fbf8;
		}

		.summary:hover {
			background-color: #dff7df;
		}


		.header {
			td {
				text-align: center;
				font-weight: bold;
				height: 35px;
			}
		}
	}
</style>
