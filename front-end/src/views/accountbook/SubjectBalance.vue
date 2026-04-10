<template>
	<app-content class="h-panel">
		<div class="h-panel-bar">
			<span class="h-panel-title">科目余额表</span>
		</div>
		<div class="margin-right-left margin-top">
			<account-date-choose v-model="accountDate"/>
			<span class="float-right">
				<Checkbox v-model="showNumPrice">显示数量金额</Checkbox>
				<Button color="primary" size="s" @click="printContent" style="margin-left: 15px;">打印</Button>
				<Button color="primary" size="s" @click="exportExcel" style="margin-left: 10px;">导出Excel</Button>
			</span>
		</div>
		<div class="h-panel-body">
			<table class="balance" v-if="!showNumPrice">
				<thead class="header">
				<tr>
					<td rowspan="2">科目编码</td>
					<td rowspan="2">科目名称</td>
					<td colspan="2">期初余额</td>
					<td colspan="2">本期发生额</td>
					<td colspan="2">期末余额</td>
				</tr>
				<tr>
					<td>借方</td>
					<td>贷方</td>
					<td>借方</td>
					<td>贷方</td>
					<td>借方</td>
					<td>贷方</td>
				</tr>
				</thead>
				<tbody>
				<tr v-for="item in dataList" :key="item.subjecId">
					<td :style="{'padding-left':(item.level)*10+'px'}">{{item.code}}</td>
					<td :style="{'padding-left':(item.level)*10+'px'}"><span class="text-hover">{{item.name}}</span></td>
					<td align="right">{{item.beginningDebitBalance|numFormat}}</td>
					<td align="right">{{item.beginningCreditBalance|numFormat}}</td>
					<td align="right">{{item.currentDebitAmount|numFormat}}</td>
					<td align="right">{{item.currentCreditAmount|numFormat}}</td>
					<td :class="{tip:item.endingDebitBalance<0}" align="right">{{item.endingDebitBalance|numFormat}}</td>
					<td :class="{tip:item.endingCreditBalance<0}" align="right">{{item.endingCreditBalance|numFormat}}</td>
				</tr>
				<tr v-if="!dataList.length">
					<td colspan="8" class="text-center padding">暂无数据</td>
				</tr>
				</tbody>
			</table>
			<table class="balance" v-else>
				<thead class="header">
				<tr>
					<td rowspan="2">科目编码</td>
					<td rowspan="2">科目名称</td>
					<td colspan="4">期初余额</td>
					<td colspan="4">本期发生额</td>
					<td colspan="4">期末余额</td>
				</tr>
				<tr>
					<td>借方数量</td>
					<td>借方金额</td>
					<td>贷方数量</td>
					<td>贷方金额</td>
					<td>借方数量</td>
					<td>借方金额</td>
					<td>贷方数量</td>
					<td>贷方金额</td>
					<td>借方数量</td>
					<td>借方金额</td>
					<td>贷方数量</td>
					<td>贷方金额</td>
				</tr>
				</thead>
				<tbody>
				<tr v-for="item in dataList" :key="item.subjecId">
					<td :style="{'padding-left':(item.level)*10+'px'}">{{item.code}}</td>
					<td :style="{'padding-left':(item.level)*10+'px'}"><span class="text-hover">{{item.name}}</span></td>
					<td class="text-right">&nbsp;</td>
					<td class="text-right" align="right">{{item.beginningDebitBalance|numFormat}}</td>
					<td class="text-right">&nbsp;</td>
					<td class="text-right" align="right">{{item.beginningCreditAmount|numFormat}}</td>

					<td class="text-right" align="right">{{item.currentDebitAmountNum|numFormat}}</td>
					<td class="text-right" align="right">{{item.currentDebitAmount|numFormat}}</td>
					<td class="text-right" align="right">{{item.currentCreditAmountNum|numFormat}}</td>
					<td class="text-right" align="right">{{item.currentCreditAmount|numFormat}}</td>

					<td class="text-right" align="right">{{item.endingDebitBalanceNum|numFormat}}</td>
					<td class="text-right" align="right">{{item.endingDebitBalance|numFormat}}</td>
					<td class="text-right" align="right">{{item.endingCreditBalanceNum|numFormat}}</td>
					<td class="text-right" align="right">{{item.endingCreditBalance|numFormat}}</td>
				</tr>
				<tr v-if="!dataList.length">
					<td colspan="14" class="text-center padding">暂无数据</td>
				</tr>
				</tbody>
			</table>
		</div>
	</app-content>
</template>

<script>
	import XLSX from 'xlsx'
	export default {
		name: "SubjectBalance",
		data() {
			return {
				unitName: '',
				dataList: [],
				accountDate: null,
				showNumPrice: false,
				loading: false
			}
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
				this.$api.accountbook.loadSubjectBalance({
					accountDate: this.accountDate,
					showNumPrice: this.showNumPrice
				}).then(({data}) => {
					this.dataList = data;
					this.loading = false;
				});
			},
			printContent() {
				let tableEl = document.querySelector('.balance');
				if (!tableEl) {
					this.$Message.warn('没有数据可打印');
					return;
				}
				
				let unitName = this.currentAccountSets ? (this.currentAccountSets.unitName || this.currentAccountSets.name || '') : '';
			let periodEnd = this.getAccountPeriodEnd(this.accountDate);
				let html = '<html><head><meta charset="utf-8"><title>科目余额表</title><style>';
				html += 'body{font-family:"宋体";font-size:12px;}table{width:100%;border-collapse:collapse;}td,th{border:1px solid #333;padding:4px;font-size:11px;text-align:right;}';
				html += '</style></head><body>';
				html += '<h2 style=\"text-align:center\">' + (unitName ? unitName + ' ' : '') + '科目余额表</h2>';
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
					XLSX.utils.book_append_sheet(wb, ws, '科目余额表');
					XLSX.writeFile(wb, '科目余额表.xlsx');
				} catch(e) {
					console.error('Export error:', e);
					this.$Message.error('导出失败: ' + e.message);
				}
			}
		}
	}

import { mapState } from 'vuex';</script>

<style scoped lang="less">
	.balance {
		width: 100%;
		border-collapse: collapse;

		td {
			padding: 0 8px;
			border: 1px solid #e2e2e2;
			font-size: 12px;
			height: 32px;

			&.tip {
				background-color: #FFEEEF;
			}
		}

		tbody tr:nth-child(even) {
			background-color: #f8fbf8;
		}

		tbody tr:hover {
			background-color: #F0F6FF;
		}

		.header {
			td {
				background-color: #F5F5F5;
				text-align: center;
				font-weight: bold;
				height: 35px;
			}
		}
	}
</style>
