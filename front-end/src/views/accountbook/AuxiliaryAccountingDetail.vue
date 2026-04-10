<template>
	<app-content class="h-panel">
		<div class="h-panel-bar">
			<span class="h-panel-title">
				<template v-if="auxiliary">{{auxiliary.name}}</template><template v-if="auxiliaryItem">:{{auxiliaryItem.name}}</template> 明细账</span>
		</div>
		<div class="margin-right-left margin-top margin-bottom">
			<account-date-choose v-model="accountDate"/>
			<span class="float-right">
				<Button :disabled="!auxiliary" :loading="loading" color="primary" @click="doSearch">查询</Button>
				<Button :disabled="!dataList.length" color="primary" size="s" @click="printContent" style="margin-left: 15px;">打印</Button>
				<Button :disabled="!dataList.length" color="primary" size="s" @click="exportExcel" style="margin-left: 10px;">导出Excel</Button>
			</span>
		</div>
		<Row type="flex" :space-x="10" class="margin-right-left">
			<Cell class="label">辅助类别：</Cell>
			<Cell>
				<Select type="object" v-model="auxiliary" :deletable="false" style="min-width: 100px" :datas="auxiliaryType" keyName="id" titleName="name"/>
			</Cell>
			<Cell :flex="1">
				<!--<div class="float-right">
					<Checkbox v-model="showNumPrice">显示数量金额</Checkbox>
				</div>-->
			</Cell>
		</Row>
		<Row class="h-panel-body" type="flex" :space-x="10">
			<Cell :flex="1">
				<Table :datas="dataList" :border="true" :loading="loading">
					<TableItem title="日期" prop="voucherDate" :width="85"></TableItem>
					<TableItem title="凭证字号" :width="85">
						<template slot-scope="{data}" v-if="data.word">
							<router-link :to="{name:'VoucherForm',params:{voucherId:data.voucherId}}">{{data.word}}-{{data.code}}</router-link>
						</template>
					</TableItem>
					<TableItem title="摘要" prop="summary"></TableItem>
					<TableItem title="借方" align="right" :width="85">
						<template slot-scope="{data}">
							{{data.debitAmount|numFormat}}
						</template>
					</TableItem>
					<TableItem title="贷方" align="right" :width="85">
						<template slot-scope="{data}">
							{{data.creditAmount|numFormat}}
						</template>
					</TableItem>
					<TableItem title="方向" prop="balanceDirection" align="center" :width="50"></TableItem>
					<TableItem title="余额" align="right" :width="85">
						<template slot-scope="{data}">
							{{data.balance|numFormat}}
						</template>
					</TableItem>
				</Table>
			</Cell>
			<Cell v-width="200">
				<Tree @select="doSelect" :option="param" ref="auxiliary" filterable selectOnClick className="h-tree-theme-row-selected"></Tree>
			</Cell>
		</Row>
	</app-content>
</template>

<script>
	import XLSX from 'xlsx'
	export default {
		name: "AuxiliaryAccountingDetail",
		data() {
			return {
				unitName: '',
				dataList: [],
				loading: false,
				showNumPrice: false,
				param: {
					keyName: 'id',
					parentName: 'parentId',
					titleName: 'name',
					dataMode: 'list',
					datas: []
				},
				accountDate: null,
				auxiliary: null,
				auxiliaryItem: null,
				auxiliaryType: []
			}
		},
		computed: {
			...mapState(['currentAccountSets']),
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
			loadAuxiliaryType() {
				this.$api.setting.accountingCategory.list().then(({data}) => {
					this.auxiliaryType = data;
				});
			},
			loadList() {
				this.loading = true;
				this.$api.accountbook.loadAuxiliaryDetails({
					accountDate: this.accountDate,
					auxiliaryId: this.auxiliary.id,
					auxiliaryItemId: this.auxiliaryItem.id,
				}).then(({data}) => {
					this.dataList = data;
				}).finally(() => {
					this.loading = false;
				});
			},
			loadAuxiliaryList() {
				this.dataList = [];
				this.$api.accountbook.loadAuxiliaryList({
					auxiliaryId: this.auxiliary.id
				}).then(({data}) => {
					data.forEach(val => val.name = val.code + " " + val.name);
					data = data.sort((a, b) => a.code.localeCompare(b.code));
					this.$set(this.param, "datas", data);
					if (data.length) {
						this.auxiliaryItem = data[0];
						this.loadList();
						this.$nextTick(() => {
							this.$refs.auxiliary.updateSelect(this.auxiliaryItem.id);
						});
					}
				});
			},
			doSearch() {
				this.loadAuxiliaryList();
			},
			doSelect(node) {
				this.auxiliaryItem = node;
				this.loadList();
			},
			printContent() {
				let tableEl = document.querySelector('.h-table');
				if (!tableEl) {
					this.$Message.warn('没有数据可打印');
					return;
				}
				
				let html = '<html><head><meta charset="utf-8"><title>核算项目明细账</title><style>';
				html += 'body{font-family:"宋体";font-size:12px;}table{width:100%;border-collapse:collapse;}td,th{border:1px solid #333;padding:4px;font-size:11px;}';
				html += '</style></head><body>';
				html += '<h2 style="text-align:center">' + (this.auxiliary ? this.auxiliary.name : '') + (this.auxiliaryItem ? ':' + this.auxiliaryItem.name : '') + ' 明细账</h2>';
				let unitName = this.currentAccountSets ? (this.currentAccountSets.unitName || this.currentAccountSets.name || '') : '';
			let periodEnd = this.getAccountPeriodEnd(this.accountDate);
			html += '<p style=\"text-align:center\">会计期间：' + (periodEnd || '') + '</p>';
				html += tableEl.outerHTML;
				html += '</body></html>';
				
				let printWindow = window.open('', '_blank');
				printWindow.document.write(html);
				printWindow.document.close();
				setTimeout(() => printWindow.print(), 500);
			},
			exportExcel() {
				try {
					let table = document.querySelector('.h-table');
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
					XLSX.utils.book_append_sheet(wb, ws, '核算项目明细');
					XLSX.writeFile(wb, '核算项目明细账.xlsx');
				} catch(e) {
					console.error('Export error:', e);
					this.$Message.error('导出失败: ' + e.message);
				}
			}
		},
		mounted() {
			// 初始化会计期间
			if (this.currentAccountSets && this.currentAccountSets.currentAccountDate) {
				this.accountDate = this.currentAccountSets.currentAccountDate;
			} else {
				let now = new Date();
				this.accountDate = now.getFullYear() + '-' + (now.getMonth() + 1);
			}
			this.loadAuxiliaryType();
			this.$nextTick(() => {
				this.loadAuxiliaryList();
			});
		}
	}

import { mapState } from 'vuex';</script>

<style scoped>

</style>